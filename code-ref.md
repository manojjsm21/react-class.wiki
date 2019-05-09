import React from "react";
import Tour from "../Tour/Tour.react";
import Agent from "../Agent/Agent.react";
import AddTour from "../AddTour/AddTour.react";

class TourMgr extends React.Component {
  constructor(props) {
    super(props);
    this.state = { tourList: [], agents: [], sText: "", tourmaster: [] };
  }

  componentDidMount() {
    const urls = [
      "http://localhost:4000/summerTours",
      "http://localhost:4000/agents"
    ];
    urls.map((url, key) => {
      fetch(url)
        .then(resp => resp.json())
        .then(data => {
          key == 0
            ? this.setState({ tourList: data, tourmaster: data })
            : this.setState({ agents: data });
        });
    });
  }

  handelChange = event => {
    const value = event.target.value;
    const fil = this.state.tourmaster.filter(i => i.tourName.includes(value));
    this.setState(prevState => ({ ...prevState, tourList: fil, sText: value }));
  };

  render() {
    return (
      <div>
        <h1>Tours</h1>
        Search{" "}
        <input
          type="text"
          name="tourName"
          value={this.state.sText}
          onChange={this.handelChange}
        />
        <div className="row">
          <Tour tourList={this.state.tourList} />
        </div>
        <h1>Agents</h1>
        <div className="row">
          {this.state.agents.map(eachTour => {
            return (
              <Agent
                id={eachTour.id}
                key={eachTour.id}
                Name={eachTour.Name}
                Contact={eachTour.Contact}
              />
            );
          })}
        </div>
        <AddTour />
      </div>
    );
  }
}

export default TourMgr;



------------------------------

import React from "react";

const Tour = props => {
  return (
    <div>
      {props.tourList.map(eachTour => {
        return (
          <div
            className="card border-primary mb-3"
            style={{ maxWidth: "18rem" }}
          >
            <div className="card-header">{eachTour.tourName}</div>
            <div className="card-body text-primary">
              <h5 className="card-title">
                Id: {eachTour.id} | |Cost: {eachTour.cost}
              </h5>
              <p className="card-text"> </p>
            </div>
          </div>
        );
      })}
    </div>
  );
};

export default Tour;
